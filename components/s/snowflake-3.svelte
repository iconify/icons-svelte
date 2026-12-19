<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/ge6ni4bjk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ge6ni4bjk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:snowflake-3" {...props}></Icon>
