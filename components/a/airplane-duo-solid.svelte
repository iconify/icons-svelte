<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yyz697bhk.css';
import '../../css/q/q11021bio.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="yyz697bhk"/><path clip-rule="evenodd" class="q11021bio"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:airplane-duo-solid" {...props}></Icon>
