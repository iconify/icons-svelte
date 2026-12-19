<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p31q8pbqw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p31q8pbqw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:traffic-sign-keep-down-left" {...props}></Icon>
