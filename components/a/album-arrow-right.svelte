<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g55h6-bmi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g55h6-bmi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:album-arrow-right" {...props}></Icon>
