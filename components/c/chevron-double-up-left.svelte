<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gr2huw02v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gr2huw02v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-double-up-left" {...props}></Icon>
