<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p54c-pbgb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p54c-pbgb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:badge-help-solid" {...props}></Icon>
