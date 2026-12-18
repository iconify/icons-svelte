<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tfrvldbui.css';
import '../../css/d/dvic_l6xm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tfrvldbui"/><path class="dvic_l6xm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:instagram-contrast" {...props}></Icon>
