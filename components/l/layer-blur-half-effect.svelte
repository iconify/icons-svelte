<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yqi9-tbut.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yqi9-tbut"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layer-blur-half-effect" {...props}></Icon>
