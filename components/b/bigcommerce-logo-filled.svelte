<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/enby-jbqc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="enby-jbqc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bigcommerce-logo-filled" {...props}></Icon>
