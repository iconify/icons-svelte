<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vggx3gb4o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vggx3gb4o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:webcomponentsorg-logo-filled" {...props}></Icon>
