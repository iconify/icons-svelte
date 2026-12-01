<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pzhv2-15m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pzhv2-15m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:vault-filled" {...props}></Icon>
