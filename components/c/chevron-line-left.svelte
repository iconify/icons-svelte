<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hpdi6x9ep.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hpdi6x9ep"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-line-left" {...props}></Icon>
