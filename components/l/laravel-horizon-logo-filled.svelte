<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x2-2_acpc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x2-2_acpc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:laravel-horizon-logo-filled" {...props}></Icon>
