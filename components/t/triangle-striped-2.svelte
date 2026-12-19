<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oo2yo3tdj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oo2yo3tdj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:triangle-striped-2" {...props}></Icon>
