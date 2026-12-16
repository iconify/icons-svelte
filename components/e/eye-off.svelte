<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a9f7d1p1o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a9f7d1p1o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:eye-off" {...props}></Icon>
