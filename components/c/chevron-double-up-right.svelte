<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gn0_3xpww.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gn0_3xpww"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-double-up-right" {...props}></Icon>
