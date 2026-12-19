<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zskaveb9l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zskaveb9l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:map-pin-user" {...props}></Icon>
