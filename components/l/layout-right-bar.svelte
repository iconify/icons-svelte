<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d8iloq_3z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d8iloq_3z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-right-bar" {...props}></Icon>
