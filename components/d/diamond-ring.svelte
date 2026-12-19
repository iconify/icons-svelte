<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vsz-o8bnv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vsz-o8bnv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-ring" {...props}></Icon>
