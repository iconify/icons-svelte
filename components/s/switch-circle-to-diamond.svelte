<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m9tdk6-el.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m9tdk6-el"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:switch-circle-to-diamond" {...props}></Icon>
