<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tm89vymzm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tm89vymzm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:square-arrow-up-right-exit" {...props}></Icon>
