<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cq_het3zx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cq_het3zx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:grok-solid" {...props}></Icon>
