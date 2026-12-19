<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vj1cjab0o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vj1cjab0o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:menu-10" {...props}></Icon>
