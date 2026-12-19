<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lfimt737e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lfimt737e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-fat-up" {...props}></Icon>
