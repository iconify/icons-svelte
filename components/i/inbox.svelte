<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/me6699b_l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="me6699b_l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:inbox" {...props}></Icon>
