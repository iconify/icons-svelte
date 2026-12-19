<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t9fv38bjv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t9fv38bjv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:box-open-arrow-right" {...props}></Icon>
