<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ef895lxdh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ef895lxdh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:phone" {...props}></Icon>
