<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tm3sdyspc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tm3sdyspc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hyperskill-logo-filled" {...props}></Icon>
