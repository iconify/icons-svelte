<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c92uh3dai.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c92uh3dai"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shopping-bag-3" {...props}></Icon>
