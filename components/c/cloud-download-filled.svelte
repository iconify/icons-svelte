<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nyxid_5do.css';
import '../../css/y/ypy968biv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nyxid_5do"/><path class="ypy968biv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:cloud-download-filled" {...props}></Icon>
