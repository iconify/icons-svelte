<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uefe--bkg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uefe--bkg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:line-join-bevel" {...props}></Icon>
