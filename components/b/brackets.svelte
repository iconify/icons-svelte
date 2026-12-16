<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mltq6tb8x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mltq6tb8x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:brackets" {...props}></Icon>
