<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r2t9zzb4a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r2t9zzb4a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-2-blocks-horiz-top" {...props}></Icon>
