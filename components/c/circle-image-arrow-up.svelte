<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d8cc89ywe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d8cc89ywe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-image-arrow-up" {...props}></Icon>
