<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cee7avbwy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cee7avbwy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:body-front" {...props}></Icon>
