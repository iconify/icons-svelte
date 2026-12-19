<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o3kelvdtg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o3kelvdtg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:inner-shadow-down-left" {...props}></Icon>
