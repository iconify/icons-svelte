<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eeys5re2o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eeys5re2o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:prefect-logo-filled" {...props}></Icon>
