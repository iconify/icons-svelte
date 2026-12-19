<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hl126f-1g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hl126f-1g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:quatrefoil-straight-plus" {...props}></Icon>
