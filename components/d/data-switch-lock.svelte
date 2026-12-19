<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wn2pbh18g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wn2pbh18g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:data-switch-lock" {...props}></Icon>
