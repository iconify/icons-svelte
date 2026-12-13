<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o24pysb0b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o24pysb0b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:echo-show-8-gen-4" {...props}></Icon>
