<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hhbg5ybee.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hhbg5ybee"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:lightning-thunder-electric-on" {...props}></Icon>
