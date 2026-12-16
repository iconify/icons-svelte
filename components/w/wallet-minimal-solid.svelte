<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/okwyq72_x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="okwyq72_x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:wallet-minimal-solid" {...props}></Icon>
