<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kn-jqb_kq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="kn-jqb_kq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:globe-simple-pin" {...props}></Icon>
