<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/abmvfxygb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="abmvfxygb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bowl-rice" {...props}></Icon>
