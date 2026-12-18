<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y9tr6bcfx.css';
import '../../css/f/f5qyb8bvy.css';
import '../../css/c/cg7vlfvfy.css';
import '../../css/y/ytgi3k7su.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="y9tr6bcfx"><path class="f5qyb8bvy"/><path class="cg7vlfvfy"/><path class="ytgi3k7su"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:warning-hexagon" {...props}></Icon>
