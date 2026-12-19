<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dk8ulubrw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dk8ulubrw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shield-group" {...props}></Icon>
