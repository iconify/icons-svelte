<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hwhwd3blb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hwhwd3blb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-line-up" {...props}></Icon>
