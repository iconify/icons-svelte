<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z7pzii6jk.css';
import '../../css/j/jksntabpd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z7pzii6jk"/><path class="jksntabpd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:cloud-arrow-download-solid" {...props}></Icon>
