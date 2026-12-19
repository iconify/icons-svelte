<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nb7pf7bxf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nb7pf7bxf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:database-settings" {...props}></Icon>
