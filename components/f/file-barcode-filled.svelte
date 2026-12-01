<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k0a9hgbcr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k0a9hgbcr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:file-barcode-filled" {...props}></Icon>
