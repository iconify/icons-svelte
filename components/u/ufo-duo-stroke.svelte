<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sh3e3bcew.css';
import '../../css/q/qj0uadb9r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sh3e3bcew"/><path class="qj0uadb9r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:ufo-duo-stroke" {...props}></Icon>
