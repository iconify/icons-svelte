<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qbel1qb-p.css';
import '../../css/g/g2tkcgboe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="qbel1qb-p"/><path class="g2tkcgboe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:so-4x3" {...props}></Icon>
