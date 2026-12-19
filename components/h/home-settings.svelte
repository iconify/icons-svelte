<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o341kc7rj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o341kc7rj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:home-settings" {...props}></Icon>
