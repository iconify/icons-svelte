<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kxh6s3bzo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kxh6s3bzo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:airpod-case-open" {...props}></Icon>
