<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kcsstsbqv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kcsstsbqv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-number-8" {...props}></Icon>
