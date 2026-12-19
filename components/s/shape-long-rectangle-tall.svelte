<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bkh_wobea.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bkh_wobea"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-long-rectangle-tall" {...props}></Icon>
