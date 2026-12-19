<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r4qb1obln.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r4qb1obln"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-down-bracket" {...props}></Icon>
