<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v_g-u-b1a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v_g-u-b1a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:archive-plus" {...props}></Icon>
