<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qysl8drky.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qysl8drky"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:maas-logo-filled" {...props}></Icon>
