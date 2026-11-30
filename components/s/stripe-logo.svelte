<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x1j532byu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x1j532byu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:stripe-logo" {...props}></Icon>
