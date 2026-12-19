<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v-_4br9pn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v-_4br9pn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-chevron-down-left-up-right" {...props}></Icon>
