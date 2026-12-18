<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k-4-xw2vb.css';
import '../../css/v/v4w7ql_if.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k-4-xw2vb"/><path class="v4w7ql_if"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:vision-pro-duo-stroke" {...props}></Icon>
