<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v6750ekhs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v6750ekhs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-3-columns-2-rows-wide" {...props}></Icon>
