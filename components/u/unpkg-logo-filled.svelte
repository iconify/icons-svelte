<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/skko_acpk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="skko_acpk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:unpkg-logo-filled" {...props}></Icon>
