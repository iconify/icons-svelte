<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/urzy8k_qo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="urzy8k_qo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-fat-up-line" {...props}></Icon>
