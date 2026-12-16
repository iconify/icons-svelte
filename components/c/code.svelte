<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uw21_lrbj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uw21_lrbj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:code" {...props}></Icon>
