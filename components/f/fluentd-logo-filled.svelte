<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ecjguczus.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ecjguczus"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:fluentd-logo-filled" {...props}></Icon>
