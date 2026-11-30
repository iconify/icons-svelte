<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j-7dmnbqx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j-7dmnbqx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:shieldsio-logo" {...props}></Icon>
