<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p_tf5cbwd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p_tf5cbwd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:body-back" {...props}></Icon>
