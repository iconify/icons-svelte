<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bie_onbsr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bie_onbsr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bell-plus-corner" {...props}></Icon>
