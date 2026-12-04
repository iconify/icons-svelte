<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o8ux6b3ce.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o8ux6b3ce"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:qris" {...props}></Icon>
