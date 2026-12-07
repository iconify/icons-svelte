<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cj2s3ubwk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="cj2s3ubwk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:beach-ball-filled" {...props}></Icon>
