<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cierjmbqf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cierjmbqf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:brackets-yen" {...props}></Icon>
