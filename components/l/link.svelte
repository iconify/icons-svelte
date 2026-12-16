<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/ztopd5ofe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ztopd5ofe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:link" {...props}></Icon>
