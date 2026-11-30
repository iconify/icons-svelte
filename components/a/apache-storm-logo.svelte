<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qmvb7b42e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qmvb7b42e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:apache-storm-logo" {...props}></Icon>
