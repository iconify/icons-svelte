<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o9w-v-1mv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o9w-v-1mv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:border-top-bottom-right" {...props}></Icon>
