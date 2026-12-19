<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v5v8dd1ge.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v5v8dd1ge"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-lightning" {...props}></Icon>
