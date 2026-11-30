<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/boiy3wqyq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="boiy3wqyq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:react-query-logo" {...props}></Icon>
