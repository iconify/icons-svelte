<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kag9-eldv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kag9-eldv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-user-plus" {...props}></Icon>
