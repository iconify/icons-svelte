<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iqssk6bjy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iqssk6bjy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:width-2" {...props}></Icon>
