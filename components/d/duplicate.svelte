<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qvkj6mb3t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qvkj6mb3t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:duplicate" {...props}></Icon>
