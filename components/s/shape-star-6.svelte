<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/suwkc3bez.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="suwkc3bez"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-star-6" {...props}></Icon>
