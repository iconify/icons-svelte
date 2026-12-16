<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xvqoz8brt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xvqoz8brt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:table-minus" {...props}></Icon>
