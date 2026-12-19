<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x66tr2bqf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x66tr2bqf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:money-bold" {...props}></Icon>
