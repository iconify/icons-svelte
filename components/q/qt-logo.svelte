<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x-cdk7tgv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x-cdk7tgv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:qt-logo" {...props}></Icon>
