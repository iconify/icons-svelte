<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qh2zg31xj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qh2zg31xj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-circle-cross-line" {...props}></Icon>
