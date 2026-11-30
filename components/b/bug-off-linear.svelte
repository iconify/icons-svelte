<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="atooaxytb"/><path class="o7kl-vbyi"/><path class="vev6m9b8f"/><path class="wre8oac1k"/><path class="v2njeqw1d"/><path class="p44zvobxz"/><path class="baqhfftfl"/><path class="cfb4shbiq"/><path class="f7-vzobgk"/><path class="x5axn80ig"/><path class="r_rqp_btv"/><path class="a-4dztb1w"/><path class="b1v2snmdp"/><path class="ayo73pbzj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="solar:bug-off-linear" {...props}></Icon>
<style>
:global(.a-4dztb1w) {
  d: path("M12 22V15");
}

:global(.atooaxytb) {
  d: path("M11.4561 8H15.063C17.2376 8 19.0005 9.7629 19.0005 11.9375V15C19.0005 15.1766 18.994 15.3517 18.9811 15.525");
}

:global(.ayo73pbzj) {
  d: path("M2 2L22 22");
}

:global(.b1v2snmdp) {
  d: path("M6.22098 9.08779L3.50098 7.99979");
}

:global(.baqhfftfl) {
  d: path("M14.29 3.6257L16.9996 2");
}

:global(.cfb4shbiq) {
  d: path("M9.71048 3.6257L7.00098 2");
}

:global(.f7-vzobgk) {
  d: path("M17.7998 18.9202L19.6672 19.6672");
}

:global(.hntgybcog) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

:global(.o7kl-vbyi) {
  d: path("M18.2181 18.2181C17.0529 20.4649 14.7057 22 12 22C8.134 22 5 18.866 5 15V11.9375C5 10.0534 6.3233 8.47839 8.0912 8.09119");
}

:global(.p44zvobxz) {
  d: path("M5 14H2");
}

:global(.r_rqp_btv) {
  d: path("M6.1998 18.9203L3.5 20.0002");
}

:global(.v2njeqw1d) {
  d: path("M19 14H22");
}

:global(.vev6m9b8f) {
  d: path("M16.5002 8.2706V7.5C16.5002 5.0147 14.4855 3 12.0002 3C10.491 3 9.15527 3.743 8.33887 4.8831");
}

:global(.wre8oac1k) {
  d: path("M7.5 7.5V8.2706");
}

:global(.x5axn80ig) {
  d: path("M17.7803 9.08789L20.5004 7.99979");
}

</style>
