<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mn530pbdh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mn530pbdh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:delete-trash-3" {...props}></Icon>
