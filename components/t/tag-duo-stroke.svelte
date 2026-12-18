<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ne93fxbed.css';
import '../../css/n/nzs71tmxr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ne93fxbed"/><path class="nzs71tmxr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:tag-duo-stroke" {...props}></Icon>
