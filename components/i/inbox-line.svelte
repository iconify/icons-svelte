<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wj_h0s3-o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wj_h0s3-o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:inbox-line" {...props}></Icon>
