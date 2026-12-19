<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dls042ffm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dls042ffm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:book-open-thread-bound" {...props}></Icon>
