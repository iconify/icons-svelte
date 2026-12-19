<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ocv9jh6hy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ocv9jh6hy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:book-open" {...props}></Icon>
