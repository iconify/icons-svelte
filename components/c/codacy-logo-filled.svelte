<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eye1arb-d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eye1arb-d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:codacy-logo-filled" {...props}></Icon>
