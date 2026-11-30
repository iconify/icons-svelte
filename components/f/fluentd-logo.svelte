<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gjt5fyb1b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gjt5fyb1b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:fluentd-logo" {...props}></Icon>
