<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zeu_yibdt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zeu_yibdt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-wide-up" {...props}></Icon>
