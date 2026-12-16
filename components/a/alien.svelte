<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nh0tz-wqv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nh0tz-wqv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:alien" {...props}></Icon>
