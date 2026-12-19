<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gqg-c0bag.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gqg-c0bag"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-corner-chevron-up" {...props}></Icon>
