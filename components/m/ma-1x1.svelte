<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/om6z7p6bj.css';
import '../../css/n/num6ydb5b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="om6z7p6bj"/><path class="num6ydb5b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:ma-1x1" {...props}></Icon>
