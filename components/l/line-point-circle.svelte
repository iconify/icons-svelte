<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/or-6j9bxm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="or-6j9bxm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:line-point-circle" {...props}></Icon>
