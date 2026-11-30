<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m-quckb9t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m-quckb9t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:apache-kafka-logo" {...props}></Icon>
