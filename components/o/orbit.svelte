<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qxm0_3ktd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qxm0_3ktd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:orbit" {...props}></Icon>
