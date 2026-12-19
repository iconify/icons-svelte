<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ikaue46cc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ikaue46cc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-rectangle-round-tall" {...props}></Icon>
