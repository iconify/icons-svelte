<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tsueb5n2j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tsueb5n2j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-rotate-up" {...props}></Icon>
