<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/asfn_vbae.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="asfn_vbae"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:remove-background" {...props}></Icon>
