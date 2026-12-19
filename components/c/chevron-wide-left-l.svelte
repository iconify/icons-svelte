<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b7h5y1bvz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b7h5y1bvz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-wide-left-l" {...props}></Icon>
