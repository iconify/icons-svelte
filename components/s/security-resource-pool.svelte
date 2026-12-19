<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gs1_m1bez.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gs1_m1bez"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:security-resource-pool" {...props}></Icon>
